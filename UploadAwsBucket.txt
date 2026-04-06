package main

import (
	"context"
	"fmt"
	"mime/multipart"
	"net/http"
	"os"
	"time"

	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/s3"
	"go.uber.org/zap"
)

var (
	logger *zap.Logger
	s3Client *s3.Client
	bucketName = "SEU_BUCKET"
)

func main() {
	var err error

	// Logger profissional
	logger, _ = zap.NewProduction()
	defer logger.Sync()

	// Config AWS
	cfg, err := config.LoadDefaultConfig(context.TODO())
	if err != nil {
		logger.Fatal("Erro ao carregar config AWS", zap.Error(err))
	}

	s3Client = s3.NewFromConfig(cfg)

	http.HandleFunc("/upload", uploadHandler)

	logger.Info("Servidor iniciado", zap.String("port", "8080"))

	http.ListenAndServe(":8080", nil)
}

// Handler HTTP
func uploadHandler(w http.ResponseWriter, r *http.Request) {
	start := time.Now()

	err := r.ParseMultipartForm(10 << 20)
	if err != nil {
		logger.Error("Erro ao processar form", zap.Error(err))
		http.Error(w, "Erro no form", 400)
		return
	}

	file, handler, err := r.FormFile("file")
	if err != nil {
		logger.Error("Erro ao ler arquivo", zap.Error(err))
		http.Error(w, "Erro ao ler arquivo", 400)
		return
	}
	defer file.Close()

	key := fmt.Sprintf("uploads/%d_%s", time.Now().Unix(), handler.Filename)

	err = uploadToS3(file, key)
	if err != nil {
		logger.Error("Erro upload S3",
			zap.String("file", handler.Filename),
			zap.Error(err),
		)
		http.Error(w, "Erro upload", 500)
		return
	}

	duration := time.Since(start)

	logger.Info("Upload realizado",
		zap.String("file", handler.Filename),
		zap.String("key", key),
		zap.Duration("duration", duration),
	)

	w.Write([]byte("Upload realizado com sucesso 🚀"))
}

// Função de upload
func uploadToS3(file multipart.File, key string) error {
	_, err := s3Client.PutObject(context.TODO(), &s3.PutObjectInput{
		Bucket: &bucketName,
		Key:    &key,
		Body:   file,
	})
	return err
}