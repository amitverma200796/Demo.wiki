First add this dependency in pom.xml

 <dependency>
	        <groupId>com.google.zxing</groupId>
	        <artifactId>core</artifactId>
	         <version>3.3.3</version>
       </dependency>

	   <dependency>
		     <groupId>com.google.zxing</groupId>
		     <artifactId>javase</artifactId>
		      <version>3.3.3</version>
	   </dependency>


/**
	 * 
	 * @param salesOrderNumber
	 * @return barcode-Image
	 * @throws Exception
	 */
	@GetMapping(value = "/barcode/sales-order-no", produces = MediaType.IMAGE_PNG_VALUE)
	public ResponseEntity<BufferedImage> barbecueEAN13Barcode(@RequestParam("salesOrderNo") String salesOrderNo)
			throws Exception {
		BufferedImage bufferedImage = generateBarcodeImageForSalesOrderNo(salesOrderNo);
		return ResponseEntity.ok().body(bufferedImage);
	}

	public static BufferedImage generateBarcodeImageForSalesOrderNo(String barcodeText) throws Exception {
		Writer writer = new Code128Writer();
		BitMatrix bitMatrix = writer.encode(barcodeText, BarcodeFormat.CODE_128, 200, 100);
		return MatrixToImageWriter.toBufferedImage(bitMatrix);
	}
and create this been also

@Bean
	public HttpMessageConverter<BufferedImage> createImageHttpMessageConverter() {
		return new BufferedImageHttpMessageConverter();
	}



