# prathamik-garja
            
            <div className="mt-6 bg-green-50 rounded-lg p-4">
              <h3 className="font-semibold text-green-800 mb-3">कार्ययोजना:</h3>
              <div className="space-y-3">
                <div className="flex items-center">
                  <input type="checkbox" id="goal1" className="mr-3" />
                  <label htmlFor="goal1" className="text-gray-700">आजचे लक्ष्य निश्चित करा</label>
                </div>
                <div className="flex items-center">
                  <input type="checkbox" id="goal2" className="mr-3" />
                  <label htmlFor="goal2" className="text-gray-700">साप्ताहिक प्रगती तपासा</label>
                </div>
                <div className="flex items-center">
                  <input type="checkbox" id="goal3" className="mr-3" />
                  <label htmlFor="goal3" className="text-gray-700">यशस्वी झाल्यावर स्वतःला बक्षीस द्या</label>
                </div>
              </div>
            </div>
          </div>
        )}
      </main>
      {/* Footer */}
      <footer className="bg-white border-t border-gray-200 p-4 fixed bottom-0 w-full">
        <div className="container mx-auto text-center text-gray-600 text-sm">
          <p>संपूर्ण जीवन जगण्यासाठी - प्रत्येक गरज महत्त्वाची आहे</p>
        </div>
      </footer>
    </div>
  );
};
export default HumanNeedsApp;

